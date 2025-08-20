
<link href="https://cdnjs.cloudflare.com/ajax/libs/summernote/0.8.20/summernote-lite.min.css" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/summernote/0.8.20/summernote-lite.min.js"></script>


 <flux:field>
    <div x-data x-init="
            const summernote = $($refs.editor).summernote({
                height: 300,
                callbacks: {
                    onChange: (description) => $wire.description = description
                }
            });

            $watch('$wire.description', value => {
                if (value !== $($refs.editor).summernote('code')) {
                    $($refs.editor).summernote('code', value);
                }
            });
        ">
        <div wire:ignore>
            <textarea x-ref="editor">{!! $description !!}</textarea>
        </div>
    </div>
    <flux:error name="description" />
</flux:field>
